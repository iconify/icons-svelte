<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g2ftu9b2w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g2ftu9b2w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-doc" {...props}></Icon>
