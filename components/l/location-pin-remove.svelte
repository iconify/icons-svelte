<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/q/q0nr0abiu.css';
import '../../css/k/ktp0lz51w.css';
import '../../css/y/yxeivzb0o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="q0nr0abiu"/><path class="ktp0lz51w"/><path class="yxeivzb0o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:location-pin-remove" {...props}></Icon>
