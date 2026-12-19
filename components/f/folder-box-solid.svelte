<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t03j2ig1d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t03j2ig1d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:folder-box-solid" {...props}></Icon>
