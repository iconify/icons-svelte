<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/u/u40er6bba.css';
import '../../css/g/gklhx3bqs.css';
import '../../css/p/pc6dnuxqq.css';
import '../../css/j/jzgwjxbrg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="u40er6bba"/><g class="gklhx3bqs"><path class="pc6dnuxqq"/><path class="jzgwjxbrg"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:location-cross-twotone" {...props}></Icon>
