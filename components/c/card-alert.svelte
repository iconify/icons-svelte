<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/ia_i50bof.css';
import '../../css/a/aqg94uv8f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ia_i50bof"/><path class="aqg94uv8f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:card-alert" {...props}></Icon>
