<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mvnrmrbkq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="mvnrmrbkq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clock-warning-fill" {...props}></Icon>
