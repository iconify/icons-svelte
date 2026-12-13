<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bec2habfs.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/ocxr2abfp.css';
import '../../css/g/gj14tq4vp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bec2habfs secondary"/><g class="dt0cm9dhy primary"><path class="ocxr2abfp"/><path class="gj14tq4vp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:nodejs-duo" {...props}></Icon>
