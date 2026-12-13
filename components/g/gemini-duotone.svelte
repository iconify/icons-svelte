<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t2hhvs_nz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="primary t2hhvs_nz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:gemini-duotone" {...props}></Icon>
