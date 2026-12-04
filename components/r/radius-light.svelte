<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t1ur2f9ll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":560,"height":560};
const content = `<path clip-rule="evenodd" class="t1ur2f9ll"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:radius-light" {...props}></Icon>
