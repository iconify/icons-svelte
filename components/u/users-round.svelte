<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/anm88tb_u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="anm88tb_u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:users-round" {...props}></Icon>
