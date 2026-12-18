<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p2hk753ks.css';
import '../../css/j/jkqxz-cxp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p2hk753ks"/><path class="jkqxz-cxp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:database-contrast" {...props}></Icon>
