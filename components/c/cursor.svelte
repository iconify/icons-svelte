<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zbm66qiml.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zbm66qiml"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cursor" {...props}></Icon>
