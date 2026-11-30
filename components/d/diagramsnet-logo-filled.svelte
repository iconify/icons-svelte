<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dyufsqblb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dyufsqblb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:diagramsnet-logo-filled" {...props}></Icon>
