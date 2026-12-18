<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rh2f-3b7v.css';
import '../../css/x/xs0kat2si.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rh2f-3b7v"/><path class="xs0kat2si"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:pinterest-duo-stroke" {...props}></Icon>
