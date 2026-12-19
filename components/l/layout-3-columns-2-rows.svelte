<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ful9shxka.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ful9shxka"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-3-columns-2-rows" {...props}></Icon>
