<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o_l9-cbhj.css';
import '../../css/l/ld3ysfwdv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o_l9-cbhj"/><path class="ld3ysfwdv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:filter-funnel-duo-solid" {...props}></Icon>
