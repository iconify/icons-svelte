<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kaneucc_s.css';
import '../../css/x/xd2okf5_r.css';
import '../../css/x/xcja4qb9i.css';
import '../../css/u/un9xd1qen.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kaneucc_s"/><path class="xd2okf5_r"/><path class="xcja4qb9i"/><path class="un9xd1qen"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:textalign-left-twotone" {...props}></Icon>
