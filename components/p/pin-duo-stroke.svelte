<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m0uyvgb5m.css';
import '../../css/y/y4cbqnbbv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m0uyvgb5m"/><path class="y4cbqnbbv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:pin-duo-stroke" {...props}></Icon>
