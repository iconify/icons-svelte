<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s-srr_bap.css';
import '../../css/k/kjaq6w4et.css';
import '../../css/g/gnr__7b4k.css';
import '../../css/v/v_gnnn-1f.css';
import '../../css/h/hw75gbejg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s-srr_bap wm-k"/><path class="kjaq6w4et wm-k"/><path class="gnr__7b4k wm-k"/><path class="v_gnnn-1f wm-k"/><path class="hw75gbejg wm-s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:cauldron" {...props}></Icon>
