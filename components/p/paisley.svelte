<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zks_122fj.css';
import '../../css/k/k06_o6u8a.css';
import '../../css/g/gnag09bxp.css';
import '../../css/v/v_6oumbep.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="zks_122fj"><path class="k06_o6u8a wm-shadow"/><path class="gnag09bxp wm-k"/><path class="v_6oumbep wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:paisley" {...props}></Icon>
