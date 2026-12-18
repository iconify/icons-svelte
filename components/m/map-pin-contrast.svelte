<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lyl7xhb3m.css';
import '../../css/l/ljbu_wbfl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lyl7xhb3m"/><path class="ljbu_wbfl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:map-pin-contrast" {...props}></Icon>
