<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jbyletblp.css';
import '../../css/z/zuidq1g3q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jbyletblp"/><path class="zuidq1g3q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:copy-duo-stroke" {...props}></Icon>
