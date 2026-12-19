<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bpow5spjk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bpow5spjk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:expand-chevrons-line-vert" {...props}></Icon>
