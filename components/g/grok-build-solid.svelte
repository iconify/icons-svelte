<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ur6zr2z3c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ur6zr2z3c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:grok-build-solid" {...props}></Icon>
