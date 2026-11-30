<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/you8tcc2o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="you8tcc2o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rancher-logo-filled" {...props}></Icon>
