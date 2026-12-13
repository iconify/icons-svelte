<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oj8-ngbih.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oj8-ngbih"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:netlify-solid" {...props}></Icon>
