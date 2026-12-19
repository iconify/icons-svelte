<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e1beboahn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e1beboahn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-arrow-up" {...props}></Icon>
