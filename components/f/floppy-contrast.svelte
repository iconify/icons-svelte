<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a_t2hqb7c.css';
import '../../css/q/quwohtbxb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a_t2hqb7c"/><path class="quwohtbxb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:floppy-contrast" {...props}></Icon>
