<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gwe32d0rb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gwe32d0rb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-branch-down" {...props}></Icon>
