<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xsrg4f38b.css';
import '../../css/x/xiprupbly.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="xsrg4f38b"/><circle class="xiprupbly"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:pqcheck" {...props}></Icon>
