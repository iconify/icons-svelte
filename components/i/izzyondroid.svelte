<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/atlf87cjj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="atlf87cjj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:izzyondroid" {...props}></Icon>
