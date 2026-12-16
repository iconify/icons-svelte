<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/p/p5y5albxw.css';
import '../../css/i/iz61yqbjn.css';
import '../../css/o/onz47gbjd.css';
import '../../css/b/bihmkibog.css';
import '../../css/v/v5p160bkm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="p5y5albxw"/><path class="iz61yqbjn wm-k"/><path class="onz47gbjd wm-s"/><path class="bihmkibog wm-k"/><path class="v5p160bkm wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-pen-sketch" {...props}></Icon>
