<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k8myiig5y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k8myiig5y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:waterform-aqua-tower" {...props}></Icon>
