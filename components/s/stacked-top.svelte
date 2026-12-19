<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zoz5jqb0z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zoz5jqb0z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:stacked-top" {...props}></Icon>
