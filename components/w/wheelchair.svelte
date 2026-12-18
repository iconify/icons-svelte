<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vc4zl91lj.css';
import '../../css/l/ljeug_blc.css';
import '../../css/a/aq_140b3q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vc4zl91lj"/><path class="ljeug_blc"/><path class="aq_140b3q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:wheelchair" {...props}></Icon>
