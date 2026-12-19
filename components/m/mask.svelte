<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gncnap5sa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gncnap5sa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mask" {...props}></Icon>
