<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/thictv51m.css';
import '../../css/l/lweiywb4e.css';
import '../../css/i/if9ytvyof.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":380,"height":380};
const content = `<circle class="thictv51m"/><circle class="lweiywb4e"/><path class="if9ytvyof"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:cider" {...props}></Icon>
