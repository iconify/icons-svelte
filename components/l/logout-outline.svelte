<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hia6njbkj.css';
import '../../css/a/af3vpsbuk.css';
import '../../css/g/g11fpbcpl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hia6njbkj"/><path class="af3vpsbuk"/><path class="g11fpbcpl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:logout-outline" {...props}></Icon>
