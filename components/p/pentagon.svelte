<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rj32q2bnb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rj32q2bnb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pentagon" {...props}></Icon>
