<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/urvpb3sdv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="urvpb3sdv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bentoml-logo" {...props}></Icon>
