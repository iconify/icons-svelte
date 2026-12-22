<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ol52uq4qf.css';
import '../../css/q/qtfcxlbrn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ol52uq4qf"/><path class="qtfcxlbrn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:1337x-dark" {...props}></Icon>
