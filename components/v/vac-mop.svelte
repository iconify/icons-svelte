<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yyb9mhbqm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yyb9mhbqm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:vac-mop" {...props}></Icon>
