<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mk-glsbmi.css';
import '../../css/o/ounjvng4s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<rect class="mk-glsbmi"/><path class="ounjvng4s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:webssh" {...props}></Icon>
