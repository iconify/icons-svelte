<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/t-7lz5bmz.css';
import '../../css/i/ihvp90l6o.css';
import '../../css/y/yqp90naka.css';
import '../../css/x/x5ue36n6f.css';
import '../../css/x/xnupz1bqs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="t-7lz5bmz"/><circle class="ihvp90l6o"/><path class="yqp90naka"/><circle class="x5ue36n6f"/><path class="xnupz1bqs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:keychain" {...props}></Icon>
