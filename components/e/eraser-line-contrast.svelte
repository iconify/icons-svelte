<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x_97n0bva.css';
import '../../css/e/e6cpdl9hj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x_97n0bva"/><path class="e6cpdl9hj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:eraser-line-contrast" {...props}></Icon>
