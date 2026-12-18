<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g_e37wixe.css';
import '../../css/u/uc_8hzgxw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g_e37wixe"/><path class="uc_8hzgxw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-big-down-contrast" {...props}></Icon>
