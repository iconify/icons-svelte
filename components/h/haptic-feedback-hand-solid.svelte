<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h8bte3bvb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h8bte3bvb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:haptic-feedback-hand-solid" {...props}></Icon>
