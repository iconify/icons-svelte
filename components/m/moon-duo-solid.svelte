<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zuuqocc3a.css';
import '../../css/o/ok4x96brb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zuuqocc3a"/><path clip-rule="evenodd" class="ok4x96brb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:moon-duo-solid" {...props}></Icon>
