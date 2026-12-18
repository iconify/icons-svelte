<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/ciskmib3d.css';
import '../../css/h/hdmp3mbqh.css';
import '../../css/g/gcyh6i4bu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ciskmib3d"/><path class="hdmp3mbqh"/><path class="gcyh6i4bu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:tennis-ball" {...props}></Icon>
