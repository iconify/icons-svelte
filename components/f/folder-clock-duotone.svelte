<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/u0ywj-bju.css';
import '../../css/t/tvo4jqbvm.css';
import '../../css/f/fbas2enip.css';
import '../../css/l/l9nbagnsi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="u0ywj-bju"/><path class="tvo4jqbvm"/><path class="fbas2enip"/><path class="l9nbagnsi"/><path class="tvo4jqbvm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:folder-clock-duotone" {...props}></Icon>
