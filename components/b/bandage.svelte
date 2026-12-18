<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/g/g7yu56p0w.css';
import '../../css/p/p36h4vbij.css';
import '../../css/o/ol1atoh2o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="g7yu56p0w"/><path class="p36h4vbij"/><path class="ol1atoh2o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:bandage" {...props}></Icon>
