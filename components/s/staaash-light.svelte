<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nu3ezu-sm.css';
import '../../css/n/n9yl5cjzx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="nu3ezu-sm"/><path class="n9yl5cjzx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:staaash-light" {...props}></Icon>
