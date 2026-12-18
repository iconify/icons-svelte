<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gew-8acxd.css';
import '../../css/b/butdacb5g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gew-8acxd"/><path class="butdacb5g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:plus-square-contrast" {...props}></Icon>
