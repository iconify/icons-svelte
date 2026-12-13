<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kfk-84btb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kfk-84btb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:supabase-solid" {...props}></Icon>
