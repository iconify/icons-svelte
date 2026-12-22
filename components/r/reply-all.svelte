<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/a/abfq7rv6m.css';
import '../../css/t/tdcesmbkx.css';
import '../../css/e/ejolcjbze.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="abfq7rv6m"/><path class="tdcesmbkx"/><path class="ejolcjbze"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:reply-all" {...props}></Icon>
