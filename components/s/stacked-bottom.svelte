<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zli0jc2qt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zli0jc2qt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:stacked-bottom" {...props}></Icon>
