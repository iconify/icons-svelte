<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w57iiwbxj.css';
import '../../css/a/aso6nx7jd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w57iiwbxj"/><path class="aso6nx7jd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:external-link-square-duo-solid" {...props}></Icon>
