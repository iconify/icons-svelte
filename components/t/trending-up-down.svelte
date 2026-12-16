<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pw71b9bmn.css';
import '../../css/t/tpg4jfbzn.css';
import '../../css/i/i0ofpmbgn.css';
import '../../css/f/fcniyibpk.css';
import '../../css/i/ir1ctdb-b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pw71b9bmn wm-shadow"/><path class="tpg4jfbzn wm-k"/><path class="i0ofpmbgn wm-k"/><path class="fcniyibpk wm-a"/><path class="ir1ctdb-b wm-a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-pastel:trending-up-down" {...props}></Icon>
