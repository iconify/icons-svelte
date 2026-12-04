<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7npy0bou.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":32,"height":40};
const content = `<path class="j7npy0bou"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:rolls-royce-motor-cars" {...props}></Icon>
