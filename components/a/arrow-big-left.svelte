<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gldckns9n.css';
import '../../css/z/za13u6bkc.css';
import '../../css/l/lnjquwdbw.css';
import '../../css/f/fsns7cr2f.css';
import '../../css/z/zchqyrbqb.css';
import '../../css/k/kicie6n6f.css';
import '../../css/y/yjdzeu7rd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gldckns9n wm-shadow"/><path class="za13u6bkc"/><path class="lnjquwdbw"/><path class="fsns7cr2f"/><path class="zchqyrbqb"/><path class="kicie6n6f wm-shine"/><path class="yjdzeu7rd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-plush:arrow-big-left" {...props}></Icon>
