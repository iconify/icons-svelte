<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/chysmlb6f.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/abj86wbbk.css';
import '../../css/e/ejgz24jqu.css';
import '../../css/h/hmal_6bcw.css';
import '../../css/g/gmipzrb5x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="chysmlb6f secondary"/><g class="dt0cm9dhy primary"><path class="abj86wbbk"/><path class="ejgz24jqu"/><path class="hmal_6bcw"/><path class="gmipzrb5x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:briefcase-off-duo" {...props}></Icon>
