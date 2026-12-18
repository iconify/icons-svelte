<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vaub4ub1l.css';
import '../../css/z/z3bsme1rr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vaub4ub1l"/><path class="z3bsme1rr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:youtube-duo-solid" {...props}></Icon>
