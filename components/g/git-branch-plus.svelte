<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nrj6p8qat.css';
import '../../css/v/v-qredccz.css';
import '../../css/w/w65t7vpsn.css';
import '../../css/d/dos_yhbgg.css';
import '../../css/f/fz0963b-c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="v-qredccz"/><circle class="w65t7vpsn"/><circle class="dos_yhbgg"/><path class="fz0963b-c"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:git-branch-plus" {...props}></Icon>
