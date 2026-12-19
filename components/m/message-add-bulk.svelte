<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/r9da3qbvt.css';
import '../../css/l/ljtrztbdy.css';
import '../../css/k/k8zv9hahs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="r9da3qbvt"/><path class="ljtrztbdy"/><path class="k8zv9hahs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-add-bulk" {...props}></Icon>
