<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vsg_z39lp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vsg_z39lp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cloudera-logo-filled" {...props}></Icon>
