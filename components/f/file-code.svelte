<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dkv48acbf.css';
import '../../css/g/g9mt46brz.css';
import '../../css/j/j0pz0qboe.css';
import '../../css/r/rbm41o1un.css';
import '../../css/p/pdd242vsm.css';
import '../../css/e/e78k15v9f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="g9mt46brz"/><path class="j0pz0qboe wm-shine"/><path class="rbm41o1un wm-k"/><path class="pdd242vsm wm-a"/><path class="e78k15v9f wm-deco"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-kawaii:file-code" {...props}></Icon>
