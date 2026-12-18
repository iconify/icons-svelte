<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/r/rnzrkhbzk.css';
import '../../css/s/sul8xtbfm.css';
import '../../css/f/fj17ykbet.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="rnzrkhbzk"/><path class="sul8xtbfm"/><path class="fj17ykbet"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:terminal-square" {...props}></Icon>
