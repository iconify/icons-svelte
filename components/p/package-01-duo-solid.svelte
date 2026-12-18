<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zr9vd4-ii.css';
import '../../css/l/lo-1a0bst.css';
import '../../css/m/m6sqjbctw.css';
import '../../css/t/tog6ipolt.css';
import '../../css/m/mdmxm_bko.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="lo-1a0bst"/><path class="m6sqjbctw"/><path class="tog6ipolt"/></g><path class="mdmxm_bko"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:package-01-duo-solid" {...props}></Icon>
