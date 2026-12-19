<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zohp454ep.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zohp454ep"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:security-group" {...props}></Icon>
