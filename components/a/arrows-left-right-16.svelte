<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bo8_hwtss.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path class="bo8_hwtss"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qlementine-icons:arrows-left-right-16" {...props}></Icon>
