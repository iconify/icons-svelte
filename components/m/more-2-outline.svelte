<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cb-ch558w.css';
import '../../css/g/gofck-bif.css';
import '../../css/c/cuwbmqpep.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cb-ch558w"/><path class="gofck-bif"/><path class="cuwbmqpep"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:more-2-outline" {...props}></Icon>
