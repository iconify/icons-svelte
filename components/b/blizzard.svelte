<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/skir-rbsn.css';
import '../../css/g/ggy4-9bos.css';
import '../../css/n/nu1rhjbje.css';
import '../../css/x/xlnazebuq.css';
import '../../css/d/dx_fs1b3q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="skir-rbsn"/><line x1="3" x2="9.5" y1="16.5" y2="16.5"/><circle class="ggy4-9bos"/><circle class="nu1rhjbje"/><circle class="xlnazebuq"/><circle class="dx_fs1b3q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:blizzard" {...props}></Icon>
