<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gu4an5iqz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gu4an5iqz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:person-swimming" {...props}></Icon>
