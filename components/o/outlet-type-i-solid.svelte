<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d2facrb7d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d2facrb7d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:outlet-type-i-solid" {...props}></Icon>
