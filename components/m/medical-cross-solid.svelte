<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mevjbsyea.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mevjbsyea"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:medical-cross-solid" {...props}></Icon>
