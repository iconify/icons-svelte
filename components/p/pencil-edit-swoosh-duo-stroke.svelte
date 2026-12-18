<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fv2s7rpsh.css';
import '../../css/g/ghtlj_brh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fv2s7rpsh"/><path class="ghtlj_brh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:pencil-edit-swoosh-duo-stroke" {...props}></Icon>
