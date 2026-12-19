<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fzp_kmbyv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fzp_kmbyv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:signal-off" {...props}></Icon>
