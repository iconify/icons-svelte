<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gq9py3syz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gq9py3syz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:surfboard-solid" {...props}></Icon>
