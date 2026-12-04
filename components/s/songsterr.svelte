<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p260gvimo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p260gvimo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:songsterr" {...props}></Icon>
