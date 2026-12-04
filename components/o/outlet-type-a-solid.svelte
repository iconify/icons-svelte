<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vyhvrm_zt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vyhvrm_zt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:outlet-type-a-solid" {...props}></Icon>
