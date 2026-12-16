<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/ms_uuhb4r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ms_uuhb4r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-input-solid" {...props}></Icon>
