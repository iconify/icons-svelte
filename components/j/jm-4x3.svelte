<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pc--lu46s.css';
import '../../css/m/m1xbfebow.css';
import '../../css/h/ho2dnqzdg.css';
import '../../css/m/myvnq5wys.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="pc--lu46s"/><path class="m1xbfebow"/><path class="ho2dnqzdg"/><path class="myvnq5wys"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:jm-4x3" {...props}></Icon>
