<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g525dbc4d.css';
import '../../css/e/edxnb2met.css';
import '../../css/u/ua10nn2pp.css';
import '../../css/e/e32xfxbzm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g525dbc4d"/><path class="edxnb2met"/><path class="ua10nn2pp"/><path class="e32xfxbzm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:grid-dashboard-circle-solid" {...props}></Icon>
