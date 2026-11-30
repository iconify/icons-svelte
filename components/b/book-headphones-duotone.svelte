<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/oaqm0ub5a.css';
import '../../css/o/ot8yzyb7e.css';
import '../../css/s/sgy0oab2v.css';
import '../../css/i/iglvfzb0e.css';
import '../../css/c/cumfr-bgm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="oaqm0ub5a"/><path class="ot8yzyb7e"/><path class="sgy0oab2v"/><path class="iglvfzb0e"/><path class="cumfr-bgm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:book-headphones-duotone" {...props}></Icon>
