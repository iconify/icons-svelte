<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/klajkczyv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="klajkczyv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:badge-minus-solid" {...props}></Icon>
