<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uiwghhbuu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uiwghhbuu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:loader-6" {...props}></Icon>
