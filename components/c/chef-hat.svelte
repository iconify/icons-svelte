<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rptzglbte.css';
import '../../css/b/ba4vgpsul.css';
import '../../css/h/hm1rivb8w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rptzglbte"/><path class="ba4vgpsul"/><path class="hm1rivb8w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:chef-hat" {...props}></Icon>
