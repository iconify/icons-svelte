<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kcexr0o6r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kcexr0o6r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-panel-top-2" {...props}></Icon>
