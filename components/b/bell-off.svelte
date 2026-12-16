<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kk_-qdbqc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kk_-qdbqc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:bell-off" {...props}></Icon>
