<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nv9qcacyl.css';
import '../../css/n/nzas2s0jy.css';
import '../../css/i/ijh6tz2bp.css';
import '../../css/f/fh7f98b3c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<g class="nv9qcacyl"><path class="nzas2s0jy"/><path class="ijh6tz2bp"/><path class="fh7f98b3c"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:gn-1x1" {...props}></Icon>
