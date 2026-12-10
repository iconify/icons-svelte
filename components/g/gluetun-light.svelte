<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r3bf96bwz.css';
import '../../css/k/kziphybno.css';
import '../../css/n/nc6sz0b6b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="r3bf96bwz"/><path class="kziphybno"/><path class="nc6sz0b6b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:gluetun-light" {...props}></Icon>
