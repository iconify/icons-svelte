<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d7oyzkbdl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d7oyzkbdl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cakephp-logo-filled" {...props}></Icon>
