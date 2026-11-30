<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qchs8gx2i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qchs8gx2i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:asciinema-logo-filled" {...props}></Icon>
