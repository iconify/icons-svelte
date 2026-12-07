<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ejychwvzv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path class="ejychwvzv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qlementine-icons:arrows-up-down-16" {...props}></Icon>
