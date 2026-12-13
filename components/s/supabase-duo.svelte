<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v7s5g7jpp.css';
import '../../css/d/drjoy9w4o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary v7s5g7jpp"/><path class="drjoy9w4o primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:supabase-duo" {...props}></Icon>
