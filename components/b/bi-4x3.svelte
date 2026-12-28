<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/idh2r8bch.css';
import '../../css/g/gr__pvbvk.css';
import '../../css/r/rj2gs_b9l.css';
import '../../css/q/qne7utbil.css';
import '../../css/b/b11qmxbix.css';
import '../../css/t/tx_bsrbhp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="idh2r8bch"/><path class="gr__pvbvk"/><path class="rj2gs_b9l"/><path class="qne7utbil"/><circle class="b11qmxbix"/><path class="tx_bsrbhp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:bi-4x3" {...props}></Icon>
