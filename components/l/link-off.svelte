<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iklcmjbsa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iklcmjbsa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:link-off" {...props}></Icon>
