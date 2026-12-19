<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aim399y1t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aim399y1t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:heart-edit-bold" {...props}></Icon>
