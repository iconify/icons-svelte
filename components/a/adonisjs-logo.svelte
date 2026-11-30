<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b5j2pikgm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b5j2pikgm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:adonisjs-logo" {...props}></Icon>
