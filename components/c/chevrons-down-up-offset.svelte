<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lkp0wjbso.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lkp0wjbso"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:chevrons-down-up-offset" {...props}></Icon>
