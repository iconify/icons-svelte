<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/ti5sz5blv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ti5sz5blv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:double-chevron-up" {...props}></Icon>
