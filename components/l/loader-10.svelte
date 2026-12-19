<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s68zbzb0d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s68zbzb0d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:loader-10" {...props}></Icon>
