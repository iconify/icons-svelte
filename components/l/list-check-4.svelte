<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kpt2-buix.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kpt2-buix"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:list-check-4" {...props}></Icon>
