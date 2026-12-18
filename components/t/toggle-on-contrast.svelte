<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jgveknx6m.css';
import '../../css/e/eb6ap9byv.css';
import '../../css/z/z_6rxid7c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jgveknx6m"/><path class="eb6ap9byv"/><path class="z_6rxid7c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:toggle-on-contrast" {...props}></Icon>
