<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/biyretbll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="biyretbll"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bluetooth-connect" {...props}></Icon>
